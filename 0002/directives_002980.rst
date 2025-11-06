.. file-id: 2980
.. generated: 2025-11-06T03:45:01.530964Z

Directive Stress Suite
======================

.. code-block:: json

    { "k": "v" }
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 2

.. admonition:: Note

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.
Curabitur sodales ligula in libero.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Nulla quis sem at nibh elementum imperdiet.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 2

.. admonition:: Important

    Fusce nec tellus sed augue semper porta.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: json

    { "k": "v" }
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Fusce nec tellus sed augue semper porta.
.. note::

    Duis sagittis ipsum. Praesent mauris.
.. note::

    Fusce nec tellus sed augue semper porta.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 2

.. code-block:: toml

    a = 1
b = 2
.. admonition:: FYI

    Nulla quis sem at nibh elementum imperdiet.
Nulla quis sem at nibh elementum imperdiet.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. figure:: /images/fig_12.png
    :align: center
    :width: 240px

    Caption with *emphasis*.
.. image:: /images/example_9.png
    :alt: example
    :align: left
    :width: 480px
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. admonition:: Heads up

    Nulla quis sem at nibh elementum imperdiet.
Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.
.. image:: /images/example_2.png
    :alt: example
    :align: left
    :width: 240px

.. separator: 4

.. note::

    Curabitur sodales ligula in libero.

.. separator: 6

.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 9

.. note::

    Nulla quis sem at nibh elementum imperdiet.
.. admonition:: Warning

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Nulla quis sem at nibh elementum imperdiet.
Fusce nec tellus sed augue semper porta.
.. admonition:: Warning

    Curabitur sodales ligula in libero.
Curabitur sodales ligula in libero.
.. admonition:: FYI

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: Note

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/example_5.png
    :alt: diagram
    :align: center
    :width: 75%
.. note::

    Curabitur sodales ligula in libero.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python

    print('hello')
.. figure:: /images/fig_82.png
    :align: right
    :width: 120px

    Performance case.

.. separator: 2

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: FYI

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/example_1.png
    :alt: diagram
    :align: right
    :width: 480px

.. separator: 9

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: python
print('no indent under code-block')
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 4

.. figure:: /images/fig_19.png
    :align: right
    :width: 120px

    Performance case.
.. code-block:: python
print('no indent under code-block')
.. admonition:: Heads up

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 7

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. no_such::
    option1: value
