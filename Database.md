`-- phpMyAdmin SQL Dump
-- version 4.7.7
-- https://www.phpmyadmin.net/
--
-- Host: localhost:3306
-- Generation Time: Jan 17, 2019 at 05:07 PM
-- Server version: 10.2.10-MariaDB-log
-- PHP Version: 5.6.30

SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";
SET AUTOCOMMIT = 0;
START TRANSACTION;
SET time_zone = "+00:00";

/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;
/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;
/*!40101 SET NAMES utf8mb4 */;

-- --------------------------------------------------------
--
-- Table structure for table `phocus_access_session`
--

CREATE TABLE `phocus_access_session` (
  `id` bigint(20) UNSIGNED NOT NULL,
  `application` varchar(255) NOT NULL,
  `user_id` varchar(20) NOT NULL,
  `access_token` varchar(64) NOT NULL,
  `dt_created` timestamp NOT NULL DEFAULT current_timestamp() ON UPDATE current_timestamp(),
  `version` int(11) NOT NULL
) ENGINE=MyISAM DEFAULT CHARSET=latin1;

--
-- Indexes for table `access_session`
--
ALTER TABLE `phocus_access_session`
  ADD PRIMARY KEY (`id`),
  ADD UNIQUE KEY `session` (`application`,`user_id`) USING BTREE,
  ADD KEY `access_token` (`access_token`),
  ADD KEY `application` (`application`);

--
-- AUTO_INCREMENT for table `access_session`
--
ALTER TABLE `phocus_access_session`
  MODIFY `id` bigint(20) UNSIGNED NOT NULL AUTO_INCREMENT;
COMMIT;

/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;`