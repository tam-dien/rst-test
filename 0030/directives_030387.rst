.. file-id: 30387
.. generated: 2025-11-06T03:45:06.520059Z

Directive Stress Suite
======================

.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: toml

    a = 1
b = 2
.. note::

    Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 8

.. figure:: /images/fig_32.png
    :align: left
    :width: 50%

    Sample caption.
.. image:: /images/example_6.png
    :alt: figure
    :align: left
    :width: 75%
.. image:: /images/example_9.png
    :alt: example
    :align: center
    :width: 120px

.. separator: 10

.. note::

    Fusce nec tellus sed augue semper porta.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.
.. code-block:: python
print('no indent under code-block')
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: bash

    echo hello

.. separator: 8

.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python

    print('hello')
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 2

.. image:: /images/example_7.png
    :alt: figure
    :align: left
    :width: 75%
.. code-block:: python
print('no indent under code-block')

.. separator: 2

.. figure:: /images/fig_97.png
    :align: right
    :width: 120px

    Sample caption.
.. note::

    Fusce nec tellus sed augue semper porta.
Duis sagittis ipsum. Praesent mauris.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 9

.. admonition:: FYI

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 8

.. code-block:: python

    print('hello')

.. separator: 10

.. code-block:: python
print('no indent under code-block')

.. separator: 8

.. code-block:: python
print('no indent under code-block')

.. separator: 3

.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/example_4.png
    :alt: example
    :align: center
    :width: 50%
.. image:: /images/example_2.png
    :alt: diagram
    :align: center
    :width: 75%

.. separator: 8

.. admonition:: Note

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.
.. admonition:: Heads up

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: FYI

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::

    Curabitur sodales ligula in libero.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 4

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Important

    Nulla quis sem at nibh elementum imperdiet.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
