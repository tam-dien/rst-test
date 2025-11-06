.. file-id: 36682
.. generated: 2025-11-06T03:45:07.689106Z

Directive Stress Suite
======================

.. image:: /images/example_8.png
    :alt: figure
    :align: left
    :width: 480px
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/fig_33.png
    :align: right
    :width: 480px

    Caption with *emphasis*.
.. image:: /images/example_5.png
    :alt: icon
    :align: left
    :width: 50%

.. separator: 7

.. admonition:: Note

    Fusce nec tellus sed augue semper porta.

.. separator: 5

.. code-block:: yaml

    key: value

.. separator: 7

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_87.png
    :align: right
    :width: 50%

    Caption with *emphasis*.
.. image:: /images/example_9.png
    :alt: example
    :align: right
    :width: 75%
.. admonition:: Note

    Curabitur sodales ligula in libero.
.. admonition:: FYI

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/fig_93.png
    :align: left
    :width: 50%

    Caption with *emphasis*.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Curabitur sodales ligula in libero.
Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 6

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 1

.. image:: /images/example_2.png
    :alt: figure
    :align: right
    :width: 75%
.. admonition:: Note

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.
.. code-block:: python
print('no indent under code-block')
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_29.png
    :align: right
    :width: 120px

    Demo figure.
.. admonition:: Warning

    Duis sagittis ipsum. Praesent mauris.

.. separator: 9

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 8

.. note::

    Duis sagittis ipsum. Praesent mauris.
.. image:: /images/example_2.png
    :alt: icon
    :align: right
    :width: 120px
.. note::

    Nulla quis sem at nibh elementum imperdiet.
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_7.png
    :alt: example
    :align: left
    :width: 75%
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.

.. separator: 2

.. code-block:: python
print('no indent under code-block')
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_1.png
    :alt: example
    :align: center
    :width: 240px
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 3

.. figure:: /images/fig_25.png
    :align: center
    :width: 75%

    Demo figure.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: bash

    echo hello

.. separator: 5

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: text

    console.log("hello")
.. note::

    Curabitur sodales ligula in libero.
.. code-block:: toml

    a = 1
